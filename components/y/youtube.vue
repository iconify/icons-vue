<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oeth1n_7j.css';
import '../../css/c/c_9p2xb_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oeth1n_7j"/><path class="c_9p2xb_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:youtube" /></template>
