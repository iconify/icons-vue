<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x8do2cchy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x8do2cchy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:bowl-chopsticks" /></template>
