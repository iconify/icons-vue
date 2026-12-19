<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bt6ow6wyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bt6ow6wyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:color-swatch" /></template>
