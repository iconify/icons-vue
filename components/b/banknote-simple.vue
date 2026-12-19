<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zm_r_egla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zm_r_egla"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:banknote-simple" /></template>
