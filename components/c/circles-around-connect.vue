<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asfu9pbos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asfu9pbos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-around-connect" /></template>
