<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ch252ccqw.css';
import '../../css/u/u8_bdypqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ch252ccqw"/><path class="u8_bdypqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:bug-play-filled" /></template>
