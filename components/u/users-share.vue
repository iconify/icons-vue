<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kfqj40mfx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kfqj40mfx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-share" /></template>
