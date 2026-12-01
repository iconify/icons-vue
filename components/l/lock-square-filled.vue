<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kl0--fb2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kl0--fb2m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:lock-square-filled" /></template>
