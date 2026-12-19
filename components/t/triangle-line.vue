<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zt4crobgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zt4crobgs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:triangle-line" /></template>
