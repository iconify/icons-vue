<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gnb1zsb6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gnb1zsb6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-square-overlap" /></template>
