<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rr2v1dm-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rr2v1dm-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-right-angle-double-bracket" /></template>
