<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/csg3idfaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="csg3idfaz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lamp-pendant" /></template>
