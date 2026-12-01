<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sgt94m15t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sgt94m15t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:building-castle-filled" /></template>
