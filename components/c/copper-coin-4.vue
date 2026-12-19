<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eqz57emjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eqz57emjn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:copper-coin-4" /></template>
