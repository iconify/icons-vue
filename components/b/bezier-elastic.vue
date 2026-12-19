<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynccn7j-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ynccn7j-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-elastic" /></template>
