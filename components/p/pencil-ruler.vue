<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ca0-3xbct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ca0-3xbct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-ruler" /></template>
