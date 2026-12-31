<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sc4xp0bht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sc4xp0bht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-up" /></template>
