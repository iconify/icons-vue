<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/twsr-0b2t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="twsr-0b2t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hand-swipe-left" /></template>
