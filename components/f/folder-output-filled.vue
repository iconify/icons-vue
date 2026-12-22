<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fudmh1otq.css';
import '../../css/r/rk_f9lnsv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fudmh1otq"/><path class="rk_f9lnsv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:folder-output-filled" /></template>
