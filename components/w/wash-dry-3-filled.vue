<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p4nbvcbrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p4nbvcbrt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wash-dry-3-filled" /></template>
