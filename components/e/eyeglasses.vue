<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/il89s1bxd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="il89s1bxd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:eyeglasses" /></template>
