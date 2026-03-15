# graph.py
try:
    import matplotlib
    matplotlib.use('Agg')
    import matplotlib.pyplot as plt
    MATPLOTLIB_AVAILABLE = True
except ImportError:
    MATPLOTLIB_AVAILABLE = False

import numpy as np
from datetime import datetime, timedelta

# Moon orbital parameters
orbital_period = 27.3  # days
semi_major_axis = 384400  # km (average distance from Earth)
eccentricity = 0.0549  # Moon's orbital eccentricity
perigee_distance = 356500  # km (closest point to Earth)
apogee_distance = 406700  # km (farthest point from Earth)

# Average orbital speed
avg_speed = 1.022  # km/s
perigee_speed = 1.082  # km/s (fastest)
apogee_speed = 0.970  # km/s (slowest)


def calculate_speed_at_day(day_in_cycle):
    """Calculate moon speed for a specific day in the lunar cycle"""
    # Normalize day to be within 0-27.3
    day_in_cycle = day_in_cycle % orbital_period
    # Use Kepler's second law
    speed = apogee_speed + (perigee_speed - apogee_speed) * 0.5 * (1 - np.cos(2 * np.pi * day_in_cycle / orbital_period))
    return speed


def get_lunar_day_from_date(input_date):
    """Calculate the lunar day based on user input date"""
    # New Moon reference: January 29, 2025
    new_moon_date = datetime(2025, 1, 9)
    lunar_day = (input_date - new_moon_date).days % orbital_period
    return lunar_day


def plot_speed_at_day(day_in_cycle, user_date, speed_at_day):
    """Create a graph showing the moon's speed at a specific day"""
    # Create daily data for comparison
    days = np.linspace(0, orbital_period, int(orbital_period))
    speed_variation = apogee_speed + (perigee_speed - apogee_speed) * 0.5 * (1 - np.cos(2 * np.pi * days / orbital_period))
    
    if MATPLOTLIB_AVAILABLE:
        # Create the graph
        fig, ax = plt.subplots(figsize=(14, 7))
        ax.plot(days, speed_variation, linewidth=2, marker='o', markersize=4, label="Moon's Orbital Speed", color='blue')
        
        # Highlight the user's selected day
        ax.plot(day_in_cycle, speed_at_day, 'ro', markersize=12, label=f'Day {day_in_cycle:.1f} ({user_date.strftime("%B %d, %Y")})', zorder=5)
        ax.axvline(x=day_in_cycle, color='red', linestyle='--', linewidth=1.5, alpha=0.7)
        
        # Add reference lines
        ax.axhline(y=avg_speed, color='r', linestyle='--', linewidth=1.5, label=f'Average Speed: {avg_speed} km/s', alpha=0.5)
        ax.axhline(y=perigee_speed, color='g', linestyle=':', linewidth=1.5, label=f'Perigee Speed: {perigee_speed} km/s', alpha=0.5)
        ax.axhline(y=apogee_speed, color='orange', linestyle=':', linewidth=1.5, label=f'Apogee Speed: {apogee_speed} km/s', alpha=0.5)
        
        # Add current speed annotation
        ax.annotate(f'{speed_at_day:.4f} km/s', 
                   xy=(day_in_cycle, speed_at_day), 
                   xytext=(day_in_cycle + 2, speed_at_day + 0.005),
                   fontsize=10, fontweight='bold',
                   bbox=dict(boxstyle='round,pad=0.5', facecolor='yellow', alpha=0.7),
                   arrowprops=dict(arrowstyle='->', connectionstyle='arc3,rad=0', color='red'))
        
        # Formatting
        ax.set_xlabel('Days in Lunar Month', fontsize=12, fontweight='bold')
        ax.set_ylabel('Speed (km/s)', fontsize=12, fontweight='bold')
        ax.set_title(f"Moon's Orbital Speed - Specific Date Analysis\n{user_date.strftime('%A, %B %d, %Y')}", 
                    fontsize=14, fontweight='bold')
        ax.grid(True, alpha=0.3)
        ax.legend(loc='best', fontsize=10)
        ax.set_xlim(0, orbital_period)
        fig.tight_layout()
        
        # Save the figure
        filename = f"moon_speed_day_{day_in_cycle:.1f}.png"
        fig.savefig(filename, dpi=300, bbox_inches='tight')
        plt.close(fig)
        print(f"Graph saved as '{filename}'")
        return filename
    else:
        print("Matplotlib not available for graphing")
        return None


def main():
    """Main function to get user input and display moon speed"""
    print("\n" + "="*60)
    print("   MOON ORBITAL SPEED CALCULATOR AND VISUALIZER")
    print("="*60)
    
    while True:
        try:
            print("\nChoose input method:")
            print("1. Enter specific date (YYYY-MM-DD)")
            print("2. Enter lunar day number (0-27.3)")
            print("3. View full lunar month graph")
            print("4. Exit")
            
            choice = input("\nEnter your choice (1-4): ").strip()
            
            if choice == '1':
                # Date input method
                date_str = input("Enter date (YYYY-MM-DD): ").strip()
                try:
                    user_date = datetime.strptime(date_str, "%Y-%m-%d")
                    lunar_day = get_lunar_day_from_date(user_date)
                    speed = calculate_speed_at_day(lunar_day)
                    
                    print("\n" + "-"*60)
                    print(f"Date: {user_date.strftime('%A, %B %d, %Y')}")
                    print(f"Lunar Day: {lunar_day:.2f} (out of {orbital_period} days)")
                    print(f"Moon's Speed: {speed:.4f} km/s")
                    print(f"Speed relative to average: {(speed/avg_speed - 1)*100:+.2f}%")
                    
                    # Determine position in cycle
                    if lunar_day < 7:
                        phase = "Waxing Crescent"
                    elif lunar_day < 14:
                        phase = "Waxing Gibbous"
                    elif lunar_day < 20:
                        phase = "Waning Gibbous"
                    else:
                        phase = "Waning Crescent"
                    
                    print(f"Lunar Phase: {phase}")
                    print(f"Speed relative to average: {(speed/avg_speed - 1)*100:+.2f}%")
                    print("-"*60)
                    
                    plot_speed_at_day(lunar_day, user_date, speed)
                    
                except ValueError:
                    print("Invalid date format. Please use YYYY-MM-DD (e.g., 2025-03-15)")
            
            elif choice == '2':
                # Lunar day input method
                try:
                    day_input = float(input(f"Enter lunar day (0-{orbital_period}): ").strip())
                    if 0 <= day_input <= orbital_period:
                        speed = calculate_speed_at_day(day_input)
                        reference_date = datetime(2025, 1, 29) + timedelta(days=day_input)
                        
                        print("\n" + "-"*60)
                        print(f"Lunar Day: {day_input:.2f} (out of {orbital_period} days)")
                        print(f"Approximate Date: {reference_date.strftime('%A, %B %d, %Y')}")
                        print(f"Moon's Speed: {speed:.4f} km/s")
                        print(f"Speed relative to average: {(speed/avg_speed - 1)*100:+.2f}%")
                        print("-"*60)
                        
                        plot_speed_at_day(day_input, reference_date, speed)
                    else:
                        print(f"Please enter a value between 0 and {orbital_period}")
                except ValueError:
                    print("Invalid input. Please enter a number.")
            
            elif choice == '3':
                # Full lunar month graph
                days = np.linspace(0, orbital_period, int(orbital_period))
                speed_variation = apogee_speed + (perigee_speed - apogee_speed) * 0.5 * (1 - np.cos(2 * np.pi * days / orbital_period))
                
                if MATPLOTLIB_AVAILABLE:
                    fig, ax = plt.subplots(figsize=(14, 7))
                    ax.plot(days, speed_variation, linewidth=2, marker='o', markersize=4, label="Moon's Orbital Speed", color='blue')
                    
                    ax.axhline(y=avg_speed, color='r', linestyle='--', linewidth=1.5, label=f'Average Speed: {avg_speed} km/s', alpha=0.5)
                    ax.axhline(y=perigee_speed, color='g', linestyle=':', linewidth=1.5, label=f'Perigee Speed: {perigee_speed} km/s', alpha=0.5)
                    ax.axhline(y=apogee_speed, color='orange', linestyle=':', linewidth=1.5, label=f'Apogee Speed: {apogee_speed} km/s', alpha=0.5)
                    
                    ax.set_xlabel('Days in Lunar Month', fontsize=12, fontweight='bold')
                    ax.set_ylabel('Speed (km/s)', fontsize=12, fontweight='bold')
                    ax.set_title("Moon's Complete Orbital Speed Cycle (27.3 Days)", fontsize=14, fontweight='bold')
                    ax.grid(True, alpha=0.3)
                    ax.legend(loc='best', fontsize=10)
                    ax.set_xlim(0, orbital_period)
                    fig.tight_layout()
                    
                    fig.savefig('moon_speed_complete_cycle.png', dpi=300, bbox_inches='tight')
                    plt.close(fig)
                    print("Complete lunar cycle graph saved as 'moon_speed_complete_cycle.png'")
                
                print("\n" + "="*60)
                print("LUNAR CYCLE STATISTICS:")
                print("="*60)
                print(f"Orbital Period: {orbital_period} days")
                print(f"Average Speed: {avg_speed} km/s")
                print(f"Maximum Speed (Perigee): {perigee_speed} km/s")
                print(f"Minimum Speed (Apogee): {apogee_speed} km/s")
                print(f"Speed Variation: {perigee_speed - apogee_speed:.3f} km/s")
                print("="*60)
            
            elif choice == '4':
                print("\nThank you for using Moon Speed Calculator!")
                break
            
            else:
                print("Invalid choice. Please enter 1-4.")
        
        except KeyboardInterrupt:
            print("\n\nProgram interrupted by user.")
            break
        except Exception as e:
            print(f"An error occurred: {e}")


if __name__ == "__main__":
    main()
