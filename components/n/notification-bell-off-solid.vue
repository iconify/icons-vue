<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rgr9d4bfg.css';
import '../../css/t/tapschbct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rgr9d4bfg"/><path class="tapschbct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notification-bell-off-solid" /></template>
