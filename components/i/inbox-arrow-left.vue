<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kaetilb8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kaetilb8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-arrow-left" /></template>
