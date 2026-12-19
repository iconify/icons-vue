<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jqfbdabof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jqfbdabof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-pull-request-closed" /></template>
