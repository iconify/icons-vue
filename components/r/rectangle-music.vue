<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/td8f-eiph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="td8f-eiph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-music" /></template>
