<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e08k15bnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e08k15bnw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-keyboard" /></template>
