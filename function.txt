import geopandas as gpd

def summarize_amount(shapefile_path):
    """
    Get shapefile and summarize the amount of integers in field "amount".
    Returns the total sum of field "amount".
    """
    gdf = gpd.read_file(shapefile_path)
    total_sum = gdf['amount'].sum()
    return total_sum