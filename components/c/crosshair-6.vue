<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c8fk2bcva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c8fk2bcva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:crosshair-6" /></template>
