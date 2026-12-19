<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qh11yz0mg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qh11yz0mg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-sheet" /></template>
