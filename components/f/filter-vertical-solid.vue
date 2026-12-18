<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmjkwvjvj.css';
import '../../css/f/f72dihb5t.css';
import '../../css/d/dp5-r0b-p.css';
import '../../css/s/sh-x-2b5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmjkwvjvj"/><path class="f72dihb5t"/><path class="dp5-r0b-p"/><path class="sh-x-2b5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-vertical-solid" /></template>
