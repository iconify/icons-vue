<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ijt6uemcx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ijt6uemcx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:train" /></template>
