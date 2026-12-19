<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mu78igz_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mu78igz_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-g" /></template>
