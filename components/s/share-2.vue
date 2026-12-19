<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jpcr7mbci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jpcr7mbci"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:share-2" /></template>
