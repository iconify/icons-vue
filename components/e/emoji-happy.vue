<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wkrns0b8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wkrns0b8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-happy" /></template>
