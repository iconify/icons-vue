<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iiw5l9-3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iiw5l9-3y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-s" /></template>
