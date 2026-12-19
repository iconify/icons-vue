<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gaz0-huwd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gaz0-huwd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-border-left" /></template>
