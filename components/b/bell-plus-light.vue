<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xcwl1abox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="xcwl1abox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bell-plus-light" /></template>
