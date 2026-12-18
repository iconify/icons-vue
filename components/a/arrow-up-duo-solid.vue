<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qgilszb9c.css';
import '../../css/y/y_a-d9e2p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qgilszb9c"/><path class="y_a-d9e2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-up-duo-solid" /></template>
