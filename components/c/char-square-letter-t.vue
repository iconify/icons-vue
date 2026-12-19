<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ra8h26iiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ra8h26iiw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-t" /></template>
