<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ppo5m0bls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ppo5m0bls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-plus" /></template>
