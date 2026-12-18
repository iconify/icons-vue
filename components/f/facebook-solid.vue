<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jxhg1sb0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jxhg1sb0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:facebook-solid" /></template>
