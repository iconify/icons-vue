<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rn6g0iajq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rn6g0iajq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:settings-2-filled" /></template>
