<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_n_yebfr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i_n_yebfr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-v" /></template>
