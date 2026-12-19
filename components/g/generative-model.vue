<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tx3m6g3dn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tx3m6g3dn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:generative-model" /></template>
