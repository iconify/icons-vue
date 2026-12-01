<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q3ke34bey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q3ke34bey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:hotel-service-filled" /></template>
