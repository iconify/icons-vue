<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/loka4fbws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="loka4fbws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:line-start-diamond-solid" /></template>
