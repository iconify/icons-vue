<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r2u1bfbdm.css';
import '../../css/a/avzylcczz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r2u1bfbdm"/><path class="avzylcczz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:bug-stop-filled" /></template>
