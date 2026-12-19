<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hh78iub7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh78iub7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-right-left" /></template>
