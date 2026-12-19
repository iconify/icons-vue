<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2yw40q2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2yw40q2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-z" /></template>
