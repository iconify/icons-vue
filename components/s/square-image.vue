<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vvk63t2tr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vvk63t2tr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image" /></template>
