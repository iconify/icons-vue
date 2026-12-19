<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pku_qbckr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pku_qbckr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-area-no-axes" /></template>
