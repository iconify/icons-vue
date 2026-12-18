<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gwb30ibds.css';
import '../../css/l/lfyeutbtp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gwb30ibds"/><path class="lfyeutbtp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notification-bell-off-duo-stroke" /></template>
