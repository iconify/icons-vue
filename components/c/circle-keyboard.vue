<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lc7m2abqy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lc7m2abqy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-keyboard" /></template>
