<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kktlj_bxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kktlj_bxv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-v" /></template>
