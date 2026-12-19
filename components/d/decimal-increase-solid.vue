<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xcepfkb2o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xcepfkb2o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:decimal-increase-solid" /></template>
