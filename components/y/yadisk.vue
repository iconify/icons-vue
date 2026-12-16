<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vapz91r3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vapz91r3m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:yadisk" /></template>
