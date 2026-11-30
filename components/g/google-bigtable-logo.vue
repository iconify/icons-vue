<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m7pds5blt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m7pds5blt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-bigtable-logo" /></template>
