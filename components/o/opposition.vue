<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akp1ykboc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="akp1ykboc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:opposition" /></template>
