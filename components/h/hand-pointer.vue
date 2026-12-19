<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tfn7ebc4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tfn7ebc4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hand-pointer" /></template>
