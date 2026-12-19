<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kv38s7bqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kv38s7bqe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bowl-chopsticks" /></template>
