<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cbrnn3pnr.css';
import '../../css/g/gstbv67ds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":359.39,"height":173.84,"left":0.54,"top":5.5};
const content = `<path class="cbrnn3pnr"/><path class="gstbv67ds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:pwc" /></template>
