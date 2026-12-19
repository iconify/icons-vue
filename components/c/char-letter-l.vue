<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwzmahx2o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwzmahx2o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-l" /></template>
