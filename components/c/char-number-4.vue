<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rw-qmccvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rw-qmccvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-4" /></template>
