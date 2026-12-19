<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z0nfbebiz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z0nfbebiz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-check-3" /></template>
