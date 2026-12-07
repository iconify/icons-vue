<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r1a5gjm9v.css';
import '../../css/m/myq6p4b6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r1a5gjm9v"/><path class="myq6p4b6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:tennis-ball-filled" /></template>
