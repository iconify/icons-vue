<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ogx355byk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ogx355byk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-star" /></template>
