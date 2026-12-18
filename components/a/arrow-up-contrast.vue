<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/obk7f947d.css';
import '../../css/l/lkgy5jbrd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="obk7f947d"/><path class="lkgy5jbrd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-up-contrast" /></template>
