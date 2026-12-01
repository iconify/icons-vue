<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qk833kbox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qk833kbox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tag-starred-filled" /></template>
