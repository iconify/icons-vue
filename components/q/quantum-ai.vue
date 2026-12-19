<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajn2m8bhm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajn2m8bhm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quantum-ai" /></template>
