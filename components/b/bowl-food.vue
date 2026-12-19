<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sg-s4ecau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sg-s4ecau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bowl-food" /></template>
