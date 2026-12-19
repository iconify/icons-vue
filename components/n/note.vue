<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mcw369eyg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mcw369eyg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:note" /></template>
