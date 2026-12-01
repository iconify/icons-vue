<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9459jyje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9459jyje"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:album-filled" /></template>
