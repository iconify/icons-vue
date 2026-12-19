<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fahol116a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fahol116a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:store" /></template>
