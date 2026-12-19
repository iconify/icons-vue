<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ikma22j0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ikma22j0n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-search" /></template>
