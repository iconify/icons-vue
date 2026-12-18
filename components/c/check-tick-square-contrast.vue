<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gew-8acxd.css';
import '../../css/k/ksda1gh6q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="ksda1gh6q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-contrast" /></template>
