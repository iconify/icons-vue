<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w12frby-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w12frby-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-right-round-bracket" /></template>
