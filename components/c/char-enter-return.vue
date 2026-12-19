<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vtdw47bek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vtdw47bek"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-enter-return" /></template>
