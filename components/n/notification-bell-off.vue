<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8uctqfdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m8uctqfdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notification-bell-off" /></template>
