<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w2_x3qbgd.css';
import '../../css/h/hiszw8brf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="w2_x3qbgd"/><path class="hiszw8brf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:clock-x-filled" /></template>
