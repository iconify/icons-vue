<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ny_m8abif.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ny_m8abif"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:send" /></template>
