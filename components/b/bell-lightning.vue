<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iaoo27brh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iaoo27brh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bell-lightning" /></template>
