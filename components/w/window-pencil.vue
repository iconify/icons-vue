<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tunc4tcyr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tunc4tcyr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-pencil" /></template>
