<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9nfg8b3o.css';
import '../../css/e/eiv5-dcvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r9nfg8b3o"/><path class="eiv5-dcvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-up-contrast" /></template>
