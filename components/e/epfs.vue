<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c75497bjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c75497bjq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:epfs" /></template>
