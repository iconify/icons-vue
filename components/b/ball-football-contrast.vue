<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wox5qwzdp.css';
import '../../css/k/k8i-txbqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wox5qwzdp"/><path class="k8i-txbqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ball-football-contrast" /></template>
