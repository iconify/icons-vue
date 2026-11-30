<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j72_zi9dv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j72_zi9dv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:numba-logo" /></template>
