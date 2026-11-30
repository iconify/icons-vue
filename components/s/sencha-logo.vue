<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qngf42byp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qngf42byp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sencha-logo" /></template>
