<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kjscfrb0a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kjscfrb0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-s" /></template>
