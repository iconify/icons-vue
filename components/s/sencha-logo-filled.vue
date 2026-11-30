<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c1r1s24hd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c1r1s24hd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sencha-logo-filled" /></template>
