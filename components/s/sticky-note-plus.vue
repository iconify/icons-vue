<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gxp7fpbsk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gxp7fpbsk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sticky-note-plus" /></template>
