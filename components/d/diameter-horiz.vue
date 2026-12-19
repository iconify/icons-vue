<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3qsx5bbn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z3qsx5bbn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diameter-horiz" /></template>
