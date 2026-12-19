<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tt5ptmy3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tt5ptmy3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-merge-right" /></template>
