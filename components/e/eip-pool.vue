<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m92t4mb_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m92t4mb_p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:eip-pool" /></template>
