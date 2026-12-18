<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pcout2bqe.css';
import '../../css/j/j4a2n0bks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pcout2bqe"/><path class="j4a2n0bks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-alt-contrast" /></template>
