import pandas as pd

def clean_csv(input_file, output_file=None):
    # Load the CSV file
    try:
        df = pd.read_csv(input_file)
        print(f"Loaded '{input_file}' successfully.")
    except FileNotFoundError:
        print(f"File '{input_file}' not found.")
        return
    except Exception as e:
        print(f"Error reading '{input_file}': {e}")
        return

    # Print original shape
    print(f"Original shape: {df.shape}")

    # Drop rows with missing values
    df.dropna(inplace=True)

    # Drop duplicate rows
    df.drop_duplicates(inplace=True)

    # Print cleaned shape
    print(f"Cleaned shape: {df.shape}")

    # Save to a new file if provided
    if output_file:
        df.to_csv(output_file, index=False)
        print(f"Cleaned data saved to '{output_file}'")

if __name__ == "__main__":
    # Example usage
    input_path = "your_input.csv"
    output_path = "your_output.csv"
    clean_csv(input_path, output_path)

