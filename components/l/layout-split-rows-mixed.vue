<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z6uldcccp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="z6uldcccp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="gravity-ui:layout-split-rows-mixed" /></template>
