<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nel-n_3xq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nel-n_3xq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:navigation-off-filled" /></template>
