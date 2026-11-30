<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nw7nv_8-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nw7nv_8-r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:oxc-logo" /></template>
