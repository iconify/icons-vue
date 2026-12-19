<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s6ard_ztx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s6ard_ztx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-h" /></template>
