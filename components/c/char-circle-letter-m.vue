<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r921r1-0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r921r1-0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-m" /></template>
