<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrrz7bb5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nrrz7bb5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:comment-remove-02" /></template>
