<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wg8mefbnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wg8mefbnf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inner-shadow-up-left" /></template>
