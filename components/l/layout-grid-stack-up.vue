<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ps8rwsbaz.css';
import '../../css/s/scjet0b7u.css';
import '../../css/k/k228ikbcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ps8rwsbaz"/><path class="scjet0b7u"/><path class="k228ikbcn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-up" /></template>
